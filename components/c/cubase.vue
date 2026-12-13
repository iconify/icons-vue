<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sx-4mdbxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="sx-4mdbxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:cubase" /></template>
