<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b7xqqrb5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b7xqqrb5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:package-open-thin" /></template>
