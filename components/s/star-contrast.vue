<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdlu7cbfb.css';
import '../../css/h/h2mph3fhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdlu7cbfb"/><path class="h2mph3fhb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:star-contrast" /></template>
