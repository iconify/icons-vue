<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g4sy6j14v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g4sy6j14v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:refresh" /></template>
