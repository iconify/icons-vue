<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-v8qmbht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-v8qmbht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-rotated-forbid-2-filled" /></template>
