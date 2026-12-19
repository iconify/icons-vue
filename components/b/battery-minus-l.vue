<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/slr7rzbdb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="slr7rzbdb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-minus-l" /></template>
