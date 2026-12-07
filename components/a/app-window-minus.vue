<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrpfs50ml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrpfs50ml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:app-window-minus" /></template>
