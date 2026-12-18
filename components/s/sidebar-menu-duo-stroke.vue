<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilo800gct.css';
import '../../css/u/uh-p4sb4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilo800gct"/><path class="uh-p4sb4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sidebar-menu-duo-stroke" /></template>
