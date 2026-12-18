<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1vbv3zde.css';
import '../../css/x/x_x6996ki.css';
import '../../css/x/x8h_nlmej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1vbv3zde"/><path class="x_x6996ki"/><path class="x8h_nlmej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:external-link-square-contrast" /></template>
