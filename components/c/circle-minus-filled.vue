<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lha-ssbub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lha-ssbub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circle-minus-filled" /></template>
