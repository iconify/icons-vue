<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e4h0jpb9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e4h0jpb9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:prismic-logo" /></template>
