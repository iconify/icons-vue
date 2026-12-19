<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akkq_fbjz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akkq_fbjz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-pencil" /></template>
