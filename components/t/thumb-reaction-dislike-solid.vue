<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpsahdc2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bpsahdc2t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-dislike-solid" /></template>
