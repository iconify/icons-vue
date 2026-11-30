<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r7ce5tb4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r7ce5tb4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:columns-balanced" /></template>
