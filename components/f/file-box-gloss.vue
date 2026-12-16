<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fkppe7bdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fkppe7bdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-box-gloss" /></template>
