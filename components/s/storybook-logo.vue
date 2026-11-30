<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hk_3jehra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hk_3jehra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:storybook-logo" /></template>
