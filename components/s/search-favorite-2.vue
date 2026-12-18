<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to-5kdesz.css';
import '../../css/p/p_4ra0bvj.css';
import '../../css/p/pqf2bh1jk.css';
import '../../css/c/cq9t-0tfa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="to-5kdesz"><path class="p_4ra0bvj"/><path class="pqf2bh1jk"/><path class="cq9t-0tfa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:search-favorite-2" /></template>
