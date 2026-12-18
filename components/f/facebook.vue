<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxe3pt04r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxe3pt04r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:facebook" /></template>
