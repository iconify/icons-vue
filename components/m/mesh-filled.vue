<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gmj6r1brx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gmj6r1brx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mesh-filled" /></template>
