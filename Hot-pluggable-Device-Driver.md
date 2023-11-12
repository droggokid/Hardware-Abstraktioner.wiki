![lab6](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/bd503120-0faf-421b-a5ae-551efaa309fa)

# Hot-pluggable Device Driver

## 1. Hot-Plugging af Platform Driver og Device

_a) Kopier gpio driver, makefil og plat_drv_overlay.dts._

Herunder ses makefilen kopiret fra repo:
<pre><code class="cpp">
# Kernel Module
KMODULE := plat_drv
DTB_FILE := $(KMODULE)-overlay.dtb
DTBO_FILE := $(KMODULE).dtbo
KERNELDIR = ~/sources/rpi-5.4.83
CCPREFIX = arm-poky-linux-gnueabi-

# To build modules outside of the kernel tree, we run "make"
# in the kernel source tree; the Makefile these then includes this
# Makefile once again.
# This conditional selects whether we are being included from the
# kernel Makefile or not.
ifeq ($(KERNELRELEASE),)

    # The current directory is passed to sub-makes as argument
    PWD := $(shell pwd)

modules:
        $(MAKE) ARCH=arm CROSS_COMPILE=${CCPREFIX} -C ${KERNELDIR} M=$(PWD)
  # Rename .dtb to .dtbo, required by dtoverlay
        mv $(DTB_FILE) $(DTBO_FILE)

modules_install: modules
        scp *.ko *.dtbo root@10.9.8.2:

clean:
        rm -rf *.o *.dtb *.dtbo *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions modules.order Module.symvers .*.tmp

.PHONY: default clean

else
    # called from kernel build system: just declare what our modules are
    # Ignore C90 decl after statement warning
    ccflags-y := -DDEBUG -g -std=gnu99 -Wno-declaration-after-statement
                # Device Tree Blobs to build
    always := $(DTB_FILE)
                # Kernel Object target file(s)
    obj-m += $(KMODULE).o
                # If object must be linked from multiple parts
    #xxxxmod-objs := part1.o part2.o

endif

</code></pre>

samt et screenshot af vores working directory efter at have bygget programmet med Makefilen, og derefter brugt "make clean":

![workingdir](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/a9fbbd8e-7556-4db3-89f5-9f074716f009)



_b) Tilføj hot-plugging funktionalitet._

Herunder ses vores drivers implementation af probe() og remove(). Vi har derudover tilføjet hot-plugging identificering ved at oprette of_device_id og platform_driver struct'ene. Vi har også ændret vores init() funktion ved at tilføje en linje "platform_driver_register(&my_led_platform_driver);" efter allokering af major og minor nr. og efter oprettelse af klassen. Dette vises ikke i koden nedunder. 

<pre><code class="c">
#define GPIO_NR 21
const int first_minor = 0;
const int max_devices = 255;
static dev_t devno;
static struct class *LED_class;
static struct cdev LED_cdev;
static struct device *LED_device;


static int LED_probe(struct platform_device *pdev){
    
    printk(KERN_DEBUG "New Platform device: %s\n", pdev->name);
    /* Request resources */
    gpio_request(GPIO_NR, "led");
    printk("hello from probe");
    return 0;}

static int LED_remove(struct platform_device *pdev)
{
    printk (KERN_ALERT "Removing device %s\n", pdev->name);

    gpio_free(GPIO_NR);
    printk("hello from remove");
    return 0;
}

static const struct of_device_id my_led_platform_device_match[] = {
{ .compatible = "ase, plat_drv",}, {},
};

static struct platform_driver my_led_platform_driver = {
    .probe = LED_probe,
    .remove = LED_remove,
    .driver = {
        .name = "led",
        .of_match_table = my_led_platform_device_match,
        .owner = THIS_MODULE, }, };

</code></pre>

*Hvilken headerfil skal du inkludere for at benytte platform_driver_register ?*
Vi inkluderer linux/platform_device.h

_c) Registrer device't i Linux._

Vi bruger linjen "dtoverlay -d . plat_drv.dtbo" i vores rpi's terminal efter at have scp de nødvendige filer. Og derefter kalder insmod på .ko filen:

![rpiterminal1](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/fa86ae99-7e07-409e-a840-84f329139673)

Herefter tjekker vi dmesg, for at se om driveren er loaded:

<img width="718" alt="hello" src="https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/e248995f-8f7a-44e7-ac9f-4458c4434196">


> _Spørgsmål: Er driveren tildelt major nummer (se /proc/devices), er der lavet en Sys FS klasse (se /sys/class)? Hvilke metoder er blevet kaldt i device driveren (plat_drv.c)? Hvad sker der hvis vi fjerner overlayet igen (dtoverlay -R plat_drv)? Vis resultatet af dmesg og forklar sammenhængen til det observerede med koden i plat_drv.c og sekvensdiagrammet i lektionens slides. Benyt gerne dit eget sekvensdiagram med rigtige funktionsnavne._

Vi observerer at driveren er tildelt et major nummer i /proc/devices som vist herunder:

![procdevices](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/164aec26-1237-4e1e-a594-14d4aea449c8)

og at der er blevet lavet en SYS FS klasse i /sys/class, kaldet LED-driver:

![sysclass](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/0fc761a4-deb2-4e5a-881c-78ff9a59f929)

Til at starte med, som kan ses ovenover på screenshottet af vores dmesg, er probe blevet kaldt som det første. I det vi fjerner overlayet ved at skrive "dtoverlay -R plat_drv" i terminalet, kaldes remove metoden. 

_d) I probe() skal nu oprettes et device vha device_create(). I remove() tilføjes device_destroy(). Byg og test på target._

Herunder ses en opdateret probe() og remove():

<pre><code class="c">
static int LED_probe(struct platform_device *pdev){
    
    printk(KERN_DEBUG "New Platform device: %s\n", pdev->name);
    /* Request resources */
    gpio_request(GPIO_NR, "led");
    /* Dynamically add device */
    LED_device = device_create(LED_class, NULL, MKDEV(MAJOR(devno), first_minor), NULL, "mygpio%d", GPIO_NR);
    printk("hello from probe");

    return 0;}

static int LED_remove(struct platform_device *pdev)
{
    printk (KERN_ALERT "Removing device %s\n", pdev->name);
    
    /* Remove device created in probe, this must be
    * done for all devices created in probe */
    device_destroy(LED_class,
    MKDEV(MAJOR(devno), first_minor));
    gpio_free(GPIO_NR);
    printk("hello from remove");
    return 0;
}

</code></pre>

> _Spørgsmål: Er der oprettet Sys FS devices (se /sys/class/<my_class>/)? Er der oprettet noder (/dev)? Og virker read/write metoderne?_

Man kan se på figuren nedunder at der er blevet oprettet Sys FS devices, i stien /sys/class/ :

![sysclass1](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/ae7b9e27-21d4-43b1-936b-61e90d8eb6b2)


og at der er oprettet noder i /dev ved navnet mygpio21:

![dev](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/100adf18-9c32-4bff-a80b-bb1311ac5525)

read/write metoderne fungerer som vist nedunder:


![readfunk](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/e3b8e6e4-1347-47fc-9f8e-251c0474ee97)

![writefunk](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/f6bc9daf-3f3a-4834-9d53-bba341613359)

![leeed](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/fd7efd05-8a0c-4dd4-88f0-0ebb787b2375)



## 2. Konstruktion af egen hot-pluggable GPIO device driver

_a) Flyt request_gpio(), gpio_direction...() kaldende til probe() og giv hver gpio et minor nummer._

Vi viser herunder den opdateret probe() funktion:

<pre><code class="c">

#define NUMDEVS 2
#define GPIO_NR 21
const int minor = 0;
const int max_devices = 255;
static dev_t devno;
static struct class* gpio_class;
static struct cdev gpio_cdev;

struct gpio_dev {
  int no;   // GPIO number
  int dir; // 0: in, 1: out

};

static struct gpio_dev gpio_devs[NUMDEVS] = {{12,0}, {21, 1}};
static int gpios_len = NUMDEVS;



static int plat_drv_probe(struct platform_device *pdev){

    struct device* gpio_device;
    printk(KERN_DEBUG"New Platform device: %s\n", pdev->name);
    printk ("Hello from probe");

    for(int i = 0; i < gpios_len; i++){
        //request gpionr
        gpio_request(gpio_devs[i].no, "plat_drv");

        //set direction for gpio
        if(gpio_devs[i].dir == 1){
            gpio_direction_output(gpio_devs[i].no, gpio_devs[i].dir);
        }
        else {
            gpio_direction_input(gpio_devs[i].no);
        }
        //create devices
        gpio_device = device_create(gpio_class, NULL, MKDEV(MAJOR(devno), i), NULL, "plat_drv_%d", gpio_devs[i].no);

    }

    return 0;
</code></pre>

Vi får lov til at bygge på target uden fejl.

*Spørgsmål: Oprettes der Sys FS devices? Oprettes der devices i /dev/? Hvilke gpio'er virker read/write funktionerne på?*
Vi får oprettet en klasse under /sys/class der hedder my_plat_class

![opg2sysclass](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/4a096452-b966-495f-a8a8-6f9b68373302)


Og to nodes under /dev der hedder play_drv_(12 og 21)

![opg2dev](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/1a787544-bb6e-4b48-9ed3-5e33a29c33ef)


Read/Write vil fungere på de to gpio der oprettes i /dev

_b) Gør read/write funktionerne kompatible med gpio i struct._

Til at opdatere read/write funktionerne gør vi brug af minor nummeret for det tilsvarende node vha.:

<pre><code class="c">
size_t plat_drv_read(struct file *filep, char __user *ubuf,
                                      size_t count, loff_t *f_pos)
{
  int minor;
  minor = iminor(filep->f_inode);

  [gpio_get_value(gpio_devs[.......) ]

</code></pre>

Så vores funktioner ser således ud:

<pre><code class="c">

ssize_t plat_drv_read(struct file* filep, char __user *buf, size_t count, loff_t* f_pos){

    char kbuf[12];

    int len, value, minor;

    minor = iminor(filep->f_inode);

    value = gpio_get_value(gpio_devs[minor].no);

    len = count < 12 ? count : 12;

    len = snprintf(kbuf, len, "%i", value);

    unsigned long err = copy_to_user(buf, kbuf, ++len);

    if(err) return -1;

    *f_pos += len;

    return len;

}

ssize_t plat_drv_write(struct file *filep, const char __user *ubuf, size_t count, loff_t *f_pos){

    int len, value, err = 0;
    

    char kbuf[12];

    len = count < 12 ? count : 12;

    err = copy_from_user(kbuf, ubuf, len); 

    if(err) return -EFAULT;

    kbuf[len] = 0;

    err = kstrtoint(kbuf, 0, &value);

    if(err) return -EFAULT;

    int minor = iminor(filep->f_inode);
    gpio_set_value(gpio_devs[minor].no, value);

    *f_pos += len;

    return len;

}
</code></pre>

Vi bygger på target og tjekker dmesg:

![dmesg1](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/b47bbd9a-82d5-4d89-972d-7ab076b8cfa3)

Vi skriver til led driveren og tjekker dmesg, write funktionen meddeler dog ikke at noget er blevet skrevet, så man ser kun at filen blev åbnet og lukket.

![dmesg2](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/2bbd3236-6a2b-4e9e-bb6f-aaaff1713b34)

Vi læser tilstanden på knappen

![dmesg3](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/d109d100-aa2d-4c7b-8ac9-c8cef3b4b69b)

## 3. Anvendelse af Device Tree i driver

Vi vil opdatere vores device tree til at beskrive alle GPIOs som vi hidtil har angivet i driveren som ses i ASE f-hat.
Den opdateret .dts fil ses herunder:

<pre><code class="c">
// Definitions for plat_drv-overlay module
/dts-v1/;
/plugin/;

/ {
  compatible = "brcm,bcm2835", "brcm,bcm2836", "brcm,bcm2708", "brcm,bcm2709";

  fragment@0 {
    /* Add device to base */
    target-path = "/";
    __overlay__ {
      /* instance:type */
      plat_drv: plat_drv@0 {
        /* Opdater "compatible" til den ønskede værdi */
        compatible = "ase, plat_drv";

        gpios = <&gpio 12 0>, <&gpio 16 0>, <&gpio 20 1>, <&gpio 21 1>, <&gpio 26 1> ;

        plat_drv-custom = <0x12345678>;
        status = "okay";
      };
    };
  };
};

</code></pre>

Vi opdaterer også vores probe() til at gøre brug af de ændringer defineret i device tree:

<pre><code class="c">
struct gpio_dev {
  int gpio;   // GPIO number
  int flag; // 0: in, 1: out

};

static struct gpio_dev gpio_devs[255];
int gpio_devs_cnt = 0;




static int plat_drv_probe(struct platform_device *pdev){

    int err = 0;
    struct device *dev = &pdev->dev; // Device ptr derived from current platform_device
    struct device_node *np = dev->of_node; // Device tree node ptr
    enum of_gpio_flags flag;
    int gpios_in_dt = 0;

    printk(KERN_DEBUG"New Platform device: %s\n", pdev->name);
    printk ("Hello from probe");

    gpios_in_dt = of_gpio_count(np);

    for(int i = 0; i < gpios_in_dt; i++){
        gpio_devs[i].gpio = of_get_gpio(np, i);
        of_get_gpio_flags(np, i, &flag);
        gpio_devs[i].flag = flag;
    }
    

    for(int i = 0; i < gpios_in_dt; i++){
        //request gpionr
        err = gpio_request(gpio_devs[i].gpio, "plat_drv");

        //set direction for gpio
        if(gpio_devs[i].flag == 1){
            gpio_direction_output(gpio_devs[i].gpio, gpio_devs[i].flag);
        }
        else {
            gpio_direction_input(gpio_devs[i].gpio);
        }
        //create devices
        gpio_device = device_create(gpio_class, NULL, MKDEV(MAJOR(devno), i), NULL, "plat_drv_%d", gpio_devs[i].gpio);
        if(IS_ERR(gpio_device)) pr_err("Failed to create device");
        else(gpio_devs_cnt++);
        
        printk(KERN_ALERT "Using GPIO[%i], flag:%i on major:%i, minor:%i\n",
             gpio_devs[i].gpio, gpio_devs[i].flag,
             MAJOR(devno), i);
    }

    return 0;

}


</code></pre>

Vi bygger på target uden fejl og tjekker dmesg:

![opg3dmesg](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/1dac7b47-a7df-497d-af67-03690b7c6628)

Vi tjekker derefter /dev, og tjekker om read/write fungerer på de nye nodes:

![opg3dev](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/ee1b751a-6f35-4b2a-9a47-387e4e22c91e)

![opg3readwrite](https://github.com/droggokid/Hardware-Abstraktioner/assets/73861467/ccffd4c3-983e-48d9-bae9-5aee42e372a1)

## 4. Automatisk load af Device Tree Overlay og driver modul

_a) Loade device og driver automatisk_
> 1. Kopier mit_modul.ko til /lib/modules/<linux-version>/

> 2. Registrer modulet med depmod -a

> 3. Tilføj en entry i /etc/module_load.d/

> 4. Kopier mit_overlay.dtbo til /boot/overlays/

> 5. Lav entry i /boot/config.txt

Vi har fulgt vejledningen til automatisk load af dto og driver modul, men kom desværre til at lave en fejl ift. vores /boot/config.txt og derfor ødelagt begge vores rpi'ers sd-kort.