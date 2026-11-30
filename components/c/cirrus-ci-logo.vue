<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pl4byvbpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pl4byvbpz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cirrus-ci-logo" /></template>
