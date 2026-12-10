<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5vgbcb_s.css';
import '../../css/k/krqznendx.css';
import '../../css/y/yxct1-b9z.css';
import '../../css/m/mq43vxqho.css';
import '../../css/g/gww9uib_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="krqznendx"/><path class="yxct1-b9z"/><path class="mq43vxqho"/><path class="gww9uib_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:pa-4x3" /></template>
