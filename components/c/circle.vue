<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b6f24xbuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<circle class="b6f24xbuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:circle" /></template>
