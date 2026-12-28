<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjnb0dbsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rjnb0dbsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:plane" /></template>
