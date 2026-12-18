<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l35q20b6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l35q20b6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:headphones" /></template>
