<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v3dvqacjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v3dvqacjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rubymine-logo" /></template>
