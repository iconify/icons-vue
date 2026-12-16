<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjdq9w-gt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjdq9w-gt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:wind" /></template>
