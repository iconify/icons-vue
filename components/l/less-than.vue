<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eec1qb1pw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eec1qb1pw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:less-than" /></template>
