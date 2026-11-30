<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t8hqqactl.css';
import '../../css/i/i58tk4-wx.css';
import '../../css/a/a5_-g0b0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t8hqqactl"/><path class="t8hqqactl"/><path class="i58tk4-wx"/><path class="a5_-g0b0r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:megaphone-duotone" /></template>
