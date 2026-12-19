<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jggmz7b7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jggmz7b7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-information" /></template>
