<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ua__ap3iw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ua__ap3iw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-13" /></template>
