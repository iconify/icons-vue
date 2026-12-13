<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k7r6qxbpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k7r6qxbpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:jira" /></template>
