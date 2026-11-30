<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ac-r0fb8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ac-r0fb8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:json-logo" /></template>
