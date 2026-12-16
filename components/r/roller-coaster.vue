<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/foa0r2era.css';
import '../../css/o/okhlhu4gt.css';
import '../../css/u/u0vowkb7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="foa0r2era wm-k"/><path class="okhlhu4gt wm-s"/><path class="u0vowkb7c wm-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:roller-coaster" /></template>
