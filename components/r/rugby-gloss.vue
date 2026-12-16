<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o77a4bb8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o77a4bb8u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rugby-gloss" /></template>
