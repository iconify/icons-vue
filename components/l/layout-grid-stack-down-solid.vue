<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogklg204n.css';
import '../../css/a/a5qsefbhi.css';
import '../../css/j/j-439ubjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ogklg204n"/><path class="a5qsefbhi"/><path class="j-439ubjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-down-solid" /></template>
