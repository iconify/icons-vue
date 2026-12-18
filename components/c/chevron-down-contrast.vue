<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kjbejob0g.css';
import '../../css/d/dna3o7uak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kjbejob0g"/><path class="dna3o7uak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-down-contrast" /></template>
