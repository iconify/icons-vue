<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ybnobueqd.css';
import '../../css/i/inxptqqqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ybnobueqd"/><path clip-rule="evenodd" class="inxptqqqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sidebar-menu-duo-solid" /></template>
