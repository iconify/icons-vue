<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/go_zm08lu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="go_zm08lu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:signpost" /></template>
