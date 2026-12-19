<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmr0jabvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmr0jabvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dot-pattern-effect" /></template>
