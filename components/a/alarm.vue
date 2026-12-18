<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f1v286bxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f1v286bxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alarm" /></template>
