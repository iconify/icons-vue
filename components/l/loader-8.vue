<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fm8iepbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fm8iepbll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-8" /></template>
