<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl32ilbgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl32ilbgq primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:cohere-duotone" /></template>
