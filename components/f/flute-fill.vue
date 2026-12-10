<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r3r1dbs8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="r3r1dbs8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flute-fill" /></template>
