<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ujn9jbcgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ujn9jbcgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:treasure-chest-filled" /></template>
