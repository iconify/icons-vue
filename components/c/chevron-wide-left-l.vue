<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b7h5y1bvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b7h5y1bvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-left-l" /></template>
