<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lze7sq5sq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lze7sq5sq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:cloud-rain" /></template>
