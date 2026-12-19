<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spa5egc8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spa5egc8v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:robot-3" /></template>
