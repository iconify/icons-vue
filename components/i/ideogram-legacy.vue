<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drgztew0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drgztew0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ideogram-legacy" /></template>
