<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0k069-_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f0k069-_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:swift" /></template>
