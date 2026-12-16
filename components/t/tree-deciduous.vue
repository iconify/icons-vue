<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0w0lccpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0w0lccpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:tree-deciduous" /></template>
