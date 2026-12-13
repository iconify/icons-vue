<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/x/x-vki7b2z.css';
import '../../css/m/m6a3e3btz.css';
import '../../css/g/g2ncvrepr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><rect class="x-vki7b2z"/><rect class="m6a3e3btz"/><path class="g2ncvrepr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:server" /></template>
