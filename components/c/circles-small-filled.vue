<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/winswachv.css';
import '../../css/d/dv-8u_pru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="winswachv"/><path class="dv-8u_pru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:circles-small-filled" /></template>
