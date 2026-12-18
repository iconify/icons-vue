<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jq9dzabaj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jq9dzabaj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:caret-left-right" /></template>
