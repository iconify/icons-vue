<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3m4ybkew.css';
import '../../css/g/gx_1uobph.css';
import '../../css/w/wta-gv_fe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="u3m4ybkew"/><path class="gx_1uobph"/><path class="wta-gv_fe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:th-1x1" /></template>
