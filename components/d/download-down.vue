<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hnf49cb7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hnf49cb7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-down" /></template>
