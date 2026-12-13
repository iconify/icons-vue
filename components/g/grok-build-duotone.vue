<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awuaw4v9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awuaw4v9e primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:grok-build-duotone" /></template>
