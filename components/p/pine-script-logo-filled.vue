<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_vprfbfo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_vprfbfo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pine-script-logo-filled" /></template>
