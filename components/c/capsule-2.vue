<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ke3jgobxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ke3jgobxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:capsule-2" /></template>
