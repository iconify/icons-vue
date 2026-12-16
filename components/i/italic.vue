<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aql-_cc2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aql-_cc2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:italic" /></template>
