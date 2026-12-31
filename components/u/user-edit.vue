<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgs7iabrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgs7iabrz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-edit" /></template>
