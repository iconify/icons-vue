<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hhbg5ybee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hhbg5ybee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lightning-thunder-electric-on" /></template>
