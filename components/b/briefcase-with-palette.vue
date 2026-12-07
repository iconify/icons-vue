<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yq_vi0b5a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="yq_vi0b5a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:briefcase-with-palette" /></template>
