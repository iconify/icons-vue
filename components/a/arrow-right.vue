<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbegxu37v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbegxu37v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:arrow-right" /></template>
