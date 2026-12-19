<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o0qt6nzpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o0qt6nzpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-split-line" /></template>
