<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/e/e_73d9bzx.css';
import '../../css/m/mewxv8bdy.css';
import '../../css/v/vdzn466ud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="e_73d9bzx wm-shadow"/><path class="mewxv8bdy wm-shadow"/><path class="vdzn466ud"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:usb" /></template>
