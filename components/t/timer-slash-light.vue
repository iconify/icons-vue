<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pk5z684py.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pk5z684py"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:timer-slash-light" /></template>
