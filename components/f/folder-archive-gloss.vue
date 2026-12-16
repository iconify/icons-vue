<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzwy7wbqy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jzwy7wbqy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-archive-gloss" /></template>
