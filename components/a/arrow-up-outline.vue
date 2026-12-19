<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/buche4baz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="buche4baz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-up-outline" /></template>
