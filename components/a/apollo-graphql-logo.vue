<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bf5wkpbjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bf5wkpbjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apollo-graphql-logo" /></template>
