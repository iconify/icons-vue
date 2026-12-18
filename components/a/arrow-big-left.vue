<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdxxk7pjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdxxk7pjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-big-left" /></template>
