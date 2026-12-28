<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rp7hhubqq.css';
import '../../css/r/rcdbsx65i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="rp7hhubqq"/><path class="rcdbsx65i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:testcafe" /></template>
