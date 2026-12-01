<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/buauh6b-v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="buauh6b-v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:table-row-filled" /></template>
