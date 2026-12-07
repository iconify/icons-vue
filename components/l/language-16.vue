<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utnfuxnga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="utnfuxnga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:language-16" /></template>
