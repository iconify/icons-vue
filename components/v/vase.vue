<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdcoz9mee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bdcoz9mee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:vase" /></template>
