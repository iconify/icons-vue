<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skyjvqbby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skyjvqbby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-merge-same-cells" /></template>
