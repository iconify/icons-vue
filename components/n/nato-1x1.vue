<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fs_wa9tld.css';
import '../../css/l/lun81e-uv.css';
import '../../css/f/fxzz04bfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fs_wa9tld"/><path class="lun81e-uv"/><path class="fxzz04bfq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:nato-1x1" /></template>
