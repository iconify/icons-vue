<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uk7_9nh4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uk7_9nh4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:soundcloud-solid" /></template>
