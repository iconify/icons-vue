<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s40ziyleo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s40ziyleo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:crop" /></template>
