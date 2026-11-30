<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ouv8o1fdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ouv8o1fdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:longhorn-logo" /></template>
