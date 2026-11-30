<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/y/ya-zj9bzc.css';
import '../../css/k/k70dtxn9w.css';
import '../../css/o/oyh722gtz.css';
import '../../css/s/swa2_qbpn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ya-zj9bzc"/><path class="k70dtxn9w"/><path class="oyh722gtz"/><path class="swa2_qbpn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:phone-nfc-duotone" /></template>
