<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frnr4gj6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frnr4gj6f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dgraph-logo-filled" /></template>
