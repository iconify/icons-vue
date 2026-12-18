<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/w/w-ntn2b8g.css';
import '../../css/f/f9e35m4am.css';
import '../../css/p/p-h9nqb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="w-ntn2b8g"/><path class="f9e35m4am"/></g><path class="p-h9nqb5g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:git-branch-contrast" /></template>
