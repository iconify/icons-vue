<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gy85065lx.css';
import '../../css/p/ph2k5lblk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="gy85065lx"/><path class="ph2k5lblk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cn-1x1" /></template>
