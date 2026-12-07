<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bvidl9b2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bvidl9b2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:book" /></template>
