<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/khb-_4kja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="khb-_4kja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:trello-solid" /></template>
