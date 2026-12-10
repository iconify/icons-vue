<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bp331r3zg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bp331r3zg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:gift-open" /></template>
