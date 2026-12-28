<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jqwm0spmi.css';
import '../../css/p/pcumq2tax.css';
import '../../css/o/om3nyiban.css';
import '../../css/i/iyhnuee4l.css';
import '../../css/a/a0md8qvls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jqwm0spmi"/><path class="pcumq2tax"/><path class="om3nyiban"/><circle class="iyhnuee4l"/><path class="a0md8qvls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:np-1x1" /></template>
