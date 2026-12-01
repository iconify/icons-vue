<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lh7hmebeo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lh7hmebeo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:align-box-right-stretch-filled" /></template>
