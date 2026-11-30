<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aqu27ibyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aqu27ibyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apostrophe-logo" /></template>
