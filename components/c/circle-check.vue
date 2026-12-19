<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ng0qk5b6e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ng0qk5b6e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-check" /></template>
