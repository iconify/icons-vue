<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-s1wrs7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-s1wrs7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-openoffice-logo" /></template>
