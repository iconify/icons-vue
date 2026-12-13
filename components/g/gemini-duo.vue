<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bx5z86b6r.css';
import '../../css/y/ykzzwh-ac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bx5z86b6r secondary"/><path class="primary ykzzwh-ac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:gemini-duo" /></template>
