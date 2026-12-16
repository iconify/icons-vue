<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k3ip4yvre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":139,"height":120};
const content = `<path class="k3ip4yvre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:pydantic" /></template>
