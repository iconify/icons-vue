<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i05avnbkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="i05avnbkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pencil-light" /></template>
