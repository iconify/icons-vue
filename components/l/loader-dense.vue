<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rog40jbpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rog40jbpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:loader-dense" /></template>
