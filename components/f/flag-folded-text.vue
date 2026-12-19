<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asoq-qq1c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asoq-qq1c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-folded-text" /></template>
