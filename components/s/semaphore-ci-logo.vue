<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqt1hcc4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqt1hcc4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:semaphore-ci-logo" /></template>
