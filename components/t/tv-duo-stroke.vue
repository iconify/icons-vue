<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nwxn9x1yv.css';
import '../../css/y/yas3cjbhw.css';
import '../../css/c/ccgig7b-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nwxn9x1yv"/><path class="yas3cjbhw"/><path class="ccgig7b-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tv-duo-stroke" /></template>
