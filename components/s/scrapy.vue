<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e5i055ayk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="e5i055ayk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:scrapy" /></template>
