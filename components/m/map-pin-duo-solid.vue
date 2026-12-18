<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7q_j3b9i.css';
import '../../css/g/g96cvn6eq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y7q_j3b9i"/><path class="g96cvn6eq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-pin-duo-solid" /></template>
