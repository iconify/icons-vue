<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgrx9o5-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgrx9o5-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:border-all-split-vertical" /></template>
