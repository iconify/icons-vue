<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l0-6u4bvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l0-6u4bvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:semantic-release-logo" /></template>
