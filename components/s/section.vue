<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cu--lib4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cu--lib4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:section" /></template>
